<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wqnmq9bbw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wqnmq9bbw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:planet-earth" {...props}></Icon>

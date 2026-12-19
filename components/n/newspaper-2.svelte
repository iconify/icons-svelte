<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g6oghzbrj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g6oghzbrj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:newspaper-2" {...props}></Icon>

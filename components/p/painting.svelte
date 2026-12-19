<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zg5sog8ea.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zg5sog8ea"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:painting" {...props}></Icon>

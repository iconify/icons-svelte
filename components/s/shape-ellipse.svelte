<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o2ee2c-xo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o2ee2c-xo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-ellipse" {...props}></Icon>

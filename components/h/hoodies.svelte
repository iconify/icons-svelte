<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d41tr2c9p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d41tr2c9p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hoodies" {...props}></Icon>

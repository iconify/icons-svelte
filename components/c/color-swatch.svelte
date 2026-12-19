<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bt6ow6wyp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bt6ow6wyp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:color-swatch" {...props}></Icon>

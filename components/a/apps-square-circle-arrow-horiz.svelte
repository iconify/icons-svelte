<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dsc93vmgp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dsc93vmgp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:apps-square-circle-arrow-horiz" {...props}></Icon>

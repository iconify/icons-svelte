<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ua__ap3iw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ua__ap3iw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:menu-13" {...props}></Icon>

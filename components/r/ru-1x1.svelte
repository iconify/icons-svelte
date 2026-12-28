<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/erzf03bmv.css';
import '../../css/y/y2niymbst.css';
import '../../css/i/iiw_n9bdd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="erzf03bmv"/><path class="y2niymbst"/><path class="iiw_n9bdd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:ru-1x1" {...props}></Icon>

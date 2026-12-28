<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hfdv46ima.css';
import '../../css/m/m9gu0abkh.css';
import '../../css/l/l5vc6xb-k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="hfdv46ima"/><path class="m9gu0abkh"/><path class="l5vc6xb-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:de-4x3" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g2cjzjola.css';
import '../../css/y/yazmefbnv.css';
import '../../css/y/yn0-6obbd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="g2cjzjola"/><path class="yazmefbnv"/><path class="yn0-6obbd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:cm-1x1" {...props}></Icon>

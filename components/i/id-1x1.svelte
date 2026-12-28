<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f1epu01hf.css';
import '../../css/a/amj-xlqvt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="f1epu01hf"/><path class="amj-xlqvt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:id-1x1" {...props}></Icon>

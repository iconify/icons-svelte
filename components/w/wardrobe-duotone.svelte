<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/c/ckug9kbjn.css';
import '../../css/v/v89pbbbak.css';
import '../../css/w/w3cjkmbfr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ckug9kbjn"/><path class="v89pbbbak"/><path class="w3cjkmbfr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:wardrobe-duotone" {...props}></Icon>

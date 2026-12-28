<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/b/b9u5g0bja.css';
import '../../css/h/hk57xntrv.css';
import '../../css/s/sigei6ulc.css';
import '../../css/i/i649x60vf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="b9u5g0bja"/><path class="hk57xntrv"/><path class="sigei6ulc"/><path class="i649x60vf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:mail-search-duotone" {...props}></Icon>

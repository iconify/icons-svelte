<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/j/jzc90qbcb.css';
import '../../css/o/o4wyljb_a.css';
import '../../css/k/k1ct-n3mr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="jzc90qbcb"/><path class="o4wyljb_a"/><path class="k1ct-n3mr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:contact-01" {...props}></Icon>

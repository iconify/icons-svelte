<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/iaji0abaq.css';
import '../../css/p/pmgxe6ilg.css';
import '../../css/c/c3vd_zb_n.css';
import '../../css/a/axq0ohbds.css';
import '../../css/e/esbmkmiyz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="iaji0abaq"/><circle class="pmgxe6ilg"/><path class="c3vd_zb_n"/><path class="axq0ohbds"/><path class="esbmkmiyz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:git-compare" {...props}></Icon>

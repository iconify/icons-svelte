<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/x/xlg8zrbeu.css';
import '../../css/a/adfhq-b4v.css';
import '../../css/f/f4lyuobth.css';
import '../../css/n/ndyr_vseo.css';
import '../../css/s/smimb8itv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="xlg8zrbeu"/><path class="adfhq-b4v"/><path class="f4lyuobth"/><path class="ndyr_vseo"/><path class="smimb8itv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:mail-3" {...props}></Icon>

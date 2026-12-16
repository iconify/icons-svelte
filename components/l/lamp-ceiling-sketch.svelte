<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/v/v-p6_sbhk.css';
import '../../css/j/jwsae5bjh.css';
import '../../css/b/bq4hfqbvh.css';
import '../../css/j/jjejchbem.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="v-p6_sbhk wm-k"/><path class="jwsae5bjh wm-a"/><path class="bq4hfqbvh wm-k"/><path class="jjejchbem wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:lamp-ceiling-sketch" {...props}></Icon>

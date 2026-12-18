<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/tyt_8rbjn.css';
import '../../css/b/b_kgmabli.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tyt_8rbjn"/><line x1="12" x2="12" y1="3.5" y2="14.5"/><path class="b_kgmabli"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:share-box" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rf2xtpoew.css';
import '../../css/r/r6ewv5nha.css';
import '../../css/j/ja8_bzbrz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rf2xtpoew"/><circle class="r6ewv5nha"/><circle class="ja8_bzbrz"/><line x1="2.75" x2="21.25" y1="20.75" y2="20.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:mine-cart" {...props}></Icon>

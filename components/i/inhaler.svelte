<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b1qzstdcu.css';
import '../../css/r/rkrruvb8e.css';
import '../../css/w/wv-rkng5y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b1qzstdcu"/><line x1="8" x2="10.75" y1="18.25" y2="18.25"/><circle class="rkrruvb8e"/><circle class="wv-rkng5y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:inhaler" {...props}></Icon>

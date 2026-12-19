<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/npexi2b6w.css';
import '../../css/a/atsg96b-x.css';
import '../../css/j/j9ykipbiv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="npexi2b6w"/><path class="atsg96b-x"/><path class="j9ykipbiv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:tick-circle-broken" {...props}></Icon>

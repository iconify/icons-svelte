<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/f6txxbbfa.css';
import '../../css/g/gxo705l0w.css';
import '../../css/x/x26uvrb9t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f6txxbbfa"/><path class="gxo705l0w"/><path class="x26uvrb9t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:location-cross-broken" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9tr6bcfx.css';
import '../../css/z/zczna5b9p.css';
import '../../css/c/cbqlyac2r.css';
import '../../css/b/bxrfhtbqm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="zczna5b9p"/><path class="cbqlyac2r"/><path class="bxrfhtbqm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:fish" {...props}></Icon>

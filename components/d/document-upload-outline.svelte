<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/pmyqbkb5b.css';
import '../../css/s/sm8_ztplg.css';
import '../../css/g/g56bh1bhs.css';
import '../../css/j/jf55bgb_a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="pmyqbkb5b"/><path class="sm8_ztplg"/><path class="g56bh1bhs"/><path class="jf55bgb_a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-upload-outline" {...props}></Icon>

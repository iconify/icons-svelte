<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/pg5ud-bcf.css';
import '../../css/i/i5unv0b0q.css';
import '../../css/n/n6odbabbf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="pg5ud-bcf"/><path class="i5unv0b0q"/><path class="n6odbabbf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:card-remove-bold" {...props}></Icon>

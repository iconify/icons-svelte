<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/dkrlzubvx.css';
import '../../css/n/nvnbaebno.css';
import '../../css/o/or7ylfbkb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="dkrlzubvx"/><path class="nvnbaebno"/><path class="or7ylfbkb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:card-add-bold" {...props}></Icon>

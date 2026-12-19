<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/g7z6u0b4s.css';
import '../../css/d/dkrlzubvx.css';
import '../../css/n/nvnbaebno.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="g7z6u0b4s"/><path class="dkrlzubvx"/><path class="nvnbaebno"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:card-receive-bold" {...props}></Icon>

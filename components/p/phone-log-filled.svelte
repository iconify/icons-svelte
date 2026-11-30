<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/wxcjqubsy.css';
import '../../css/q/qqcdp76nz.css';
import '../../css/z/z4m8o347y.css';
import '../../css/i/iekj5_bcj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wxcjqubsy"/><path class="qqcdp76nz"/><path class="z4m8o347y"/><path class="iekj5_bcj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:phone-log-filled" {...props}></Icon>

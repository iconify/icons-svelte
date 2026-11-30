<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/iq56ut7oh.css';
import '../../css/y/yu1df4bku.css';
import '../../css/k/kk51i4_oo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="iq56ut7oh"/><path class="yu1df4bku"/><path class="kk51i4_oo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:user-edit" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zhh28qcte.css';
import '../../css/c/cmo83vbzh.css';
import '../../css/b/b9niqcb_h.css';
import '../../css/r/rk25ntxjq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wm-k zhh28qcte"/><path class="cmo83vbzh wm-a"/><path class="b9niqcb_h wm-k"/><circle class="rk25ntxjq wm-k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:pinata-duo" {...props}></Icon>

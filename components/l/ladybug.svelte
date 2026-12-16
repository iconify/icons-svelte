<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qc35yjb8h.css';
import '../../css/e/e2yiksi1e.css';
import '../../css/c/cj3msbc3h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qc35yjb8h wm-k"/><path class="e2yiksi1e wm-k"/><path class="cj3msbc3h wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:ladybug" {...props}></Icon>

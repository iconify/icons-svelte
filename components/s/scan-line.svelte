<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bg_awpm-m.css';
import '../../css/u/ukaf7fn9w.css';
import '../../css/h/h1rp8owrp.css';
import '../../css/g/gxb7xibmo.css';
import '../../css/l/ls9chqb1f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bg_awpm-m wm-shadow"/><path class="ukaf7fn9w wm-k"/><path class="h1rp8owrp wm-k"/><path class="gxb7xibmo wm-a"/><path class="ls9chqb1f wm-a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-pastel:scan-line" {...props}></Icon>

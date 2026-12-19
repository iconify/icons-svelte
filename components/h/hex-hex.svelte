<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/in1dviszv.css';
import '../../css/n/n2b4zllui.css';
import '../../css/l/l-kbpzb9o.css';
import '../../css/s/s_kux380z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="in1dviszv"><path class="n2b4zllui"/><path class="l-kbpzb9o"/><path class="s_kux380z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:hex-hex" {...props}></Icon>

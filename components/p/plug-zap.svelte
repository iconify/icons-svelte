<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/x/x002rhqut.css';
import '../../css/i/i0z9grogg.css';
import '../../css/e/eb1k3pb4l.css';
import '../../css/a/a1c8i2j2s.css';
import '../../css/n/ngjbzjbsc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="x002rhqut"/><path class="i0z9grogg"/><path class="eb1k3pb4l"/><path class="a1c8i2j2s"/><path class="ngjbzjbsc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:plug-zap" {...props}></Icon>

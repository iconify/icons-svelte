<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/bw11e8pnd.css';
import '../../css/b/bed4-i2ks.css';
import '../../css/x/x08e4sbpw.css';
import '../../css/g/gcwyar70s.css';
import '../../css/s/s7j9dym5b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="bw11e8pnd"/><path class="bed4-i2ks"/><path class="x08e4sbpw"/><path class="gcwyar70s"/><path class="s7j9dym5b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:cloud-remove-outline" {...props}></Icon>

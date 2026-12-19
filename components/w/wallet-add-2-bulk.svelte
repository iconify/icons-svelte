<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/e31z4xn0h.css';
import '../../css/e/e7wxk9hox.css';
import '../../css/w/w62k90utt.css';
import '../../css/e/ecsah4b4i.css';
import '../../css/b/b2zwcybmi.css';
import '../../css/g/gzgtffbhf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="e31z4xn0h"/><path class="e7wxk9hox"/><path class="w62k90utt"/><path class="ecsah4b4i"/><path class="b2zwcybmi"/><path class="gzgtffbhf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wallet-add-2-bulk" {...props}></Icon>

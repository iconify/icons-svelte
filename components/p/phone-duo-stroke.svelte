<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wfr-_wf8r.css';
import '../../css/k/k9z2c7b1h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wfr-_wf8r"/><path class="k9z2c7b1h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:phone-duo-stroke" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y17_43bfg.css';
import '../../css/e/e3s-pcbpm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="y17_43bfg"/><path class="e3s-pcbpm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:car-zap-filled" {...props}></Icon>

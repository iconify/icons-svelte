<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hi73awbzy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hi73awbzy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:rectangle-vertical" {...props}></Icon>

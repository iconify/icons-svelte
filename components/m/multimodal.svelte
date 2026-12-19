<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qc4cbj2kc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qc4cbj2kc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:multimodal" {...props}></Icon>

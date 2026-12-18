<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ahq5kk-as.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ahq5kk-as"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pulse" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q30zs9q0j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q30zs9q0j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-eyes" {...props}></Icon>

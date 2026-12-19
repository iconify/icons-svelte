<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qsbtv5brl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qsbtv5brl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:external-link" {...props}></Icon>

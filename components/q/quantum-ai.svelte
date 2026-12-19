<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ajn2m8bhm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ajn2m8bhm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:quantum-ai" {...props}></Icon>

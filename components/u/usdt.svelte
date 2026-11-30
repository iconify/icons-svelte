<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lvpuvrb8r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="lvpuvrb8r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="token:usdt" {...props}></Icon>

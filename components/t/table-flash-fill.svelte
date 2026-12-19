<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cqoqx3dex.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cqoqx3dex"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-flash-fill" {...props}></Icon>

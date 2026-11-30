<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zcaijm4nx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zcaijm4nx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:adminer-logo" {...props}></Icon>

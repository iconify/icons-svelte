<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nrxw7tbhn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nrxw7tbhn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-switch-group" {...props}></Icon>

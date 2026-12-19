<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p8xbxid5i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p8xbxid5i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-checkbox-indeterminate" {...props}></Icon>

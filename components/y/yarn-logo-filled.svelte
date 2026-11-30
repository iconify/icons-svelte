<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/axl_mlb-o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="axl_mlb-o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:yarn-logo-filled" {...props}></Icon>

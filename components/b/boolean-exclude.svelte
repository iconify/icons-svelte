<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xz3hexd5t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xz3hexd5t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:boolean-exclude" {...props}></Icon>

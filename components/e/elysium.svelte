<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xz7xfpb4b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xz7xfpb4b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="token:elysium" {...props}></Icon>

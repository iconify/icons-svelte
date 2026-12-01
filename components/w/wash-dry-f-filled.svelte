<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m3qh3i6jv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m3qh3i6jv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:wash-dry-f-filled" {...props}></Icon>

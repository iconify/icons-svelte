<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/knvrk6b7z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="knvrk6b7z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:circle-half-2-filled" {...props}></Icon>

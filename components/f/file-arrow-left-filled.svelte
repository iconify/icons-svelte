<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mmwj4hbvd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mmwj4hbvd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:file-arrow-left-filled" {...props}></Icon>

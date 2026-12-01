<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s7zfq1bds.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s7zfq1bds"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:medical-cross-circle-filled" {...props}></Icon>

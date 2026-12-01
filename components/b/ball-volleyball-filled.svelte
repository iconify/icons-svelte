<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rl8oa_dwq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rl8oa_dwq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:ball-volleyball-filled" {...props}></Icon>

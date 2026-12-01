<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gr9ax4dzc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gr9ax4dzc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:photo-square-rounded-filled" {...props}></Icon>

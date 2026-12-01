<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qnmtvjb_d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qnmtvjb_d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:wash-tumble-dry-filled" {...props}></Icon>

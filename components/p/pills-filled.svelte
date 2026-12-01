<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ahyp-6eoa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ahyp-6eoa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:pills-filled" {...props}></Icon>

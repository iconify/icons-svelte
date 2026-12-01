<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v40s3hbjl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v40s3hbjl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:square-forbid-filled" {...props}></Icon>

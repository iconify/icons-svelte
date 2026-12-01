<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qzxu9zbpm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qzxu9zbpm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:shield-chevron-filled" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/voex1m4qs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="voex1m4qs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:ball-tennis-filled" {...props}></Icon>

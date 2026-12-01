<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ia29cpb1u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ia29cpb1u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:device-airtag-filled" {...props}></Icon>

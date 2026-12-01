<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/asu4rwbnn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="asu4rwbnn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:rosette-asterisk-filled" {...props}></Icon>

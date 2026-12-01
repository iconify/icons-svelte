<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x42kxhbas.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x42kxhbas"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:shadow-filled" {...props}></Icon>

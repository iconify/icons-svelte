<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vf9fn7zpo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vf9fn7zpo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:playstation-square-filled" {...props}></Icon>

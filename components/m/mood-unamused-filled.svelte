<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gfkn-eb6t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gfkn-eb6t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:mood-unamused-filled" {...props}></Icon>

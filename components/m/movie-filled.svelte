<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k0v38cvqv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k0v38cvqv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:movie-filled" {...props}></Icon>

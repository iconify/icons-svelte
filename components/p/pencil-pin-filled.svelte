<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/flz7bqb7b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="flz7bqb7b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:pencil-pin-filled" {...props}></Icon>

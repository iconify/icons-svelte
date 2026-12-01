<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/trl0c9b-g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="trl0c9b-g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:dots-circle-horizontal-filled" {...props}></Icon>

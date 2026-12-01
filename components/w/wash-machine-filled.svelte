<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hn99avb1t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hn99avb1t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:wash-machine-filled" {...props}></Icon>

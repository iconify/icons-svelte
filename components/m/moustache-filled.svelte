<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ffx0rwbhy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ffx0rwbhy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:moustache-filled" {...props}></Icon>

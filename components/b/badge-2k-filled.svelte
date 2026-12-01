<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ug87opz-b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ug87opz-b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:badge-2k-filled" {...props}></Icon>

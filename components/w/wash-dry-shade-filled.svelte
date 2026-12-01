<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jnu7vhmip.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jnu7vhmip"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:wash-dry-shade-filled" {...props}></Icon>

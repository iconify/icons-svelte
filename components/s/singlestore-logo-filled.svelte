<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eyd5ipb8f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eyd5ipb8f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:singlestore-logo-filled" {...props}></Icon>

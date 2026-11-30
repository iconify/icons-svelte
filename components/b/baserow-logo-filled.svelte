<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s-we0jboo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s-we0jboo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:baserow-logo-filled" {...props}></Icon>

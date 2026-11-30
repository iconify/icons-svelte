<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dp337ab5b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dp337ab5b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:supabase-logo-filled" {...props}></Icon>

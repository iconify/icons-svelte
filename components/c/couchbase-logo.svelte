<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vow1pj53s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vow1pj53s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:couchbase-logo" {...props}></Icon>

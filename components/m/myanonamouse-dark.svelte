<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nu-4kv0cs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="nu-4kv0cs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:myanonamouse-dark" {...props}></Icon>

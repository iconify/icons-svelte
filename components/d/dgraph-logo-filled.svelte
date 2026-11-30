<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/frnr4gj6f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="frnr4gj6f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dgraph-logo-filled" {...props}></Icon>

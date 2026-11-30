<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/okg-_wbjd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="okg-_wbjd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:github-logo" {...props}></Icon>

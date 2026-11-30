<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pqt1hcc4k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pqt1hcc4k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:semaphore-ci-logo" {...props}></Icon>

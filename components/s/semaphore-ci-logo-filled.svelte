<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wzju0hbbg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wzju0hbbg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:semaphore-ci-logo-filled" {...props}></Icon>

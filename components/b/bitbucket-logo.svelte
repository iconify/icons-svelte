<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p6n0e4bal.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p6n0e4bal"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bitbucket-logo" {...props}></Icon>

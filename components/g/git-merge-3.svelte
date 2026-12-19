<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iw5khibrn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iw5khibrn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:git-merge-3" {...props}></Icon>

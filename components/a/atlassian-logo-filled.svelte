<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hg7jl8bhx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hg7jl8bhx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:atlassian-logo-filled" {...props}></Icon>

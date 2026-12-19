<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k3sw6b33u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k3sw6b33u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:key-list" {...props}></Icon>

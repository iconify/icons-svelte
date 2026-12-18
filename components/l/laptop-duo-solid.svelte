<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kv6i54epm.css';
import '../../css/o/o0qkxstkz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kv6i54epm"/><path class="o0qkxstkz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:laptop-duo-solid" {...props}></Icon>

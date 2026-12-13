<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pozb45blq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pozb45blq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:gitlab-solid" {...props}></Icon>

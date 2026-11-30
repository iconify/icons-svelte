<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fqoh34hvk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fqoh34hvk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:grafana-logo" {...props}></Icon>

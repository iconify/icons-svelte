<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z35ixccds.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z35ixccds"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:grafana-logo-filled" {...props}></Icon>

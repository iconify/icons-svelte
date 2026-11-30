<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k7t_zhikg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k7t_zhikg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:jdoodle-logo" {...props}></Icon>

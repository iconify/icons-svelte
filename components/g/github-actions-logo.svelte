<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jsd-a7ldn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jsd-a7ldn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:github-actions-logo" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cgpynm-xv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cgpynm-xv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:material-design-icons-logo" {...props}></Icon>

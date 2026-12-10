<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7flanb5s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j7flanb5s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:brand-anthropic" {...props}></Icon>

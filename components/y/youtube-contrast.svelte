<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hzywp2bbn.css';
import '../../css/e/egk5eo9fd.css';
import '../../css/v/v6oy_kb6c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hzywp2bbn"/><path class="egk5eo9fd"/><path class="v6oy_kb6c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:youtube-contrast" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/egqyq0b3m.css';
import '../../css/l/ly4gzdb8n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="egqyq0b3m"/><path class="ly4gzdb8n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:floppy-duo-stroke" {...props}></Icon>

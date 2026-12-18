<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fi7sul62q.css';
import '../../css/g/gp1-isbqy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fi7sul62q"/><path class="gp1-isbqy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:play-circle" {...props}></Icon>

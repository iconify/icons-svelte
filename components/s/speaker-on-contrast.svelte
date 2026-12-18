<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b038w0b2g.css';
import '../../css/j/j05sypg4g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b038w0b2g"/><path class="j05sypg4g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:speaker-on-contrast" {...props}></Icon>

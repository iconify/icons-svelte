<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hzywp2bbn.css';
import '../../css/b/bqlb7gbdn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hzywp2bbn"/><path class="bqlb7gbdn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:envelope-contrast" {...props}></Icon>

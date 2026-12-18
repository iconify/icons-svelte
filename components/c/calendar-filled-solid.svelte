<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rgodokbde.css';
import '../../css/e/exi9gbdcu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rgodokbde"/><path clip-rule="evenodd" class="exi9gbdcu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:calendar-filled-solid" {...props}></Icon>

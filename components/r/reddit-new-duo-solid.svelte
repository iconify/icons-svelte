<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kko39l_cl.css';
import '../../css/s/s39lsfi6a.css';
import '../../css/f/f1c3seb2w.css';
import '../../css/x/xw6bkbcwv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kko39l_cl"/><path class="s39lsfi6a"/><path class="f1c3seb2w"/><path class="xw6bkbcwv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:reddit-new-duo-solid" {...props}></Icon>

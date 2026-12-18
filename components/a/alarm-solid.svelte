<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ojug67ujn.css';
import '../../css/p/p_qjmwbld.css';
import '../../css/h/hzf89_bbn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ojug67ujn"/><path class="p_qjmwbld"/><path clip-rule="evenodd" class="hzf89_bbn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:alarm-solid" {...props}></Icon>
